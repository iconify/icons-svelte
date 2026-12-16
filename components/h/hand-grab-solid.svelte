<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/urikioxxf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="urikioxxf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:hand-grab-solid" {...props}></Icon>
