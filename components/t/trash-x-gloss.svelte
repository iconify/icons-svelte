<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ojwjb5bik.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ojwjb5bik"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:trash-x-gloss" {...props}></Icon>
