<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b6-td4b3p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b6-td4b3p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hurricane" {...props}></Icon>
