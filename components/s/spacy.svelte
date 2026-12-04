<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yd81rqbsj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="yd81rqbsj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:spacy" {...props}></Icon>
