<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zqa9snfih.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zqa9snfih"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-element-horiz-bc" {...props}></Icon>
