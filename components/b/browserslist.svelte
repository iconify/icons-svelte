<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/ta05hvbov.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ta05hvbov"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:browserslist" {...props}></Icon>
