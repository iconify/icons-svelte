<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/orl2yaceo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="orl2yaceo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:meson" {...props}></Icon>
