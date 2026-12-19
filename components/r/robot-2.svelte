<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b38hvi-jf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b38hvi-jf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:robot-2" {...props}></Icon>
