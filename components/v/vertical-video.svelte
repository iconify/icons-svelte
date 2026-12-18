<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/issidgbdg.css';
import '../../css/l/lpvh2abfj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="issidgbdg"/><line x1="8.75" x2="10.75" y1="6" y2="6"/><line x1="13.25" x2="15.25" y1="6" y2="6"/><path class="lpvh2abfj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:vertical-video" {...props}></Icon>
