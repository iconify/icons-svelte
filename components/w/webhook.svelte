<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/yylsqbcwy.css';
import '../../css/r/rwf3yiszq.css';
import '../../css/t/ts5lygb3v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="yylsqbcwy"/><path class="rwf3yiszq"/><path class="ts5lygb3v"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:webhook" {...props}></Icon>
