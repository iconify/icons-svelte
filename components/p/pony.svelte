<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wqvv5acwm.css';
import '../../css/c/cfdifqbqw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="wqvv5acwm"/><path class="cfdifqbqw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:pony" {...props}></Icon>
