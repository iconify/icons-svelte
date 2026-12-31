<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yo5biqb0q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="yo5biqb0q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:aurelia" {...props}></Icon>
