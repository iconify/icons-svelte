<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bx91c5b6b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bx91c5b6b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shield-ai" {...props}></Icon>
