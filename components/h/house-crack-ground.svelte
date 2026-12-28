<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/utfye5bfw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="utfye5bfw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:house-crack-ground" {...props}></Icon>
