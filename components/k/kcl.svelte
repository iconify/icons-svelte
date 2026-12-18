<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/frww71xys.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="frww71xys"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:kcl" {...props}></Icon>
