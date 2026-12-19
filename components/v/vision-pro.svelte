<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aw9h7ybzh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aw9h7ybzh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:vision-pro" {...props}></Icon>
