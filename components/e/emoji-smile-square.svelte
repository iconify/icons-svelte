<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/m/m5qizqblo.css';
import '../../css/j/j3ics0bvk.css';
import '../../css/d/d51buq3ti.css';
import '../../css/y/yl6o83_mn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="m5qizqblo"/><path class="j3ics0bvk"/><path class="d51buq3ti"/><path class="yl6o83_mn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:emoji-smile-square" {...props}></Icon>
