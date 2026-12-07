<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oy5q6nb3c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="oy5q6nb3c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:glpi" {...props}></Icon>
