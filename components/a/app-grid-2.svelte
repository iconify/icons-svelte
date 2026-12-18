<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/os89zhb7i.css';
import '../../css/g/g018p5b2z.css';
import '../../css/m/mdfw68jds.css';
import '../../css/t/tkth_ueja.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="os89zhb7i"/><path class="g018p5b2z"/><path class="mdfw68jds"/><path class="tkth_ueja"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:app-grid-2" {...props}></Icon>
