<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fjpy42oer.css';
import '../../css/g/gehcqdxwu.css';
import '../../css/k/k4wspabnl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="fjpy42oer"/><path class="gehcqdxwu"/><rect class="k4wspabnl"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:sandwich" {...props}></Icon>
