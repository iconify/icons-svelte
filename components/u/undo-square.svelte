<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/mfp9yuvss.css';
import '../../css/w/w-lk6hxlm.css';
import '../../css/f/fowo-6w1j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mfp9yuvss"/><path class="w-lk6hxlm"/><path class="fowo-6w1j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:undo-square" {...props}></Icon>
