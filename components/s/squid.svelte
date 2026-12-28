<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a48aufn_p.css';
import '../../css/c/cygvh8b5n.css';
import '../../css/g/giujdsbvp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="a48aufn_p"/><path class="cygvh8b5n"/><path class="giujdsbvp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:squid" {...props}></Icon>
