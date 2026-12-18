<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/nsllv48lk.css';
import '../../css/m/mc5hajjvc.css';
import '../../css/h/hhfolg36z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="nsllv48lk"/><path class="mc5hajjvc"/><path class="hhfolg36z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:heart-remove" {...props}></Icon>
