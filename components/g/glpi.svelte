<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cgr4r9b6a.css';
import '../../css/q/q4zkbbvnb.css';
import '../../css/f/fgai8oblb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="cgr4r9b6a"/><path class="q4zkbbvnb"/><path class="fgai8oblb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:glpi" {...props}></Icon>
