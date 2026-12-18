<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/al8mucqsy.css';
import '../../css/a/aee-oz2at.css';
import '../../css/j/j9dbowghp.css';
import '../../css/u/uk7hr0bhv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="al8mucqsy"/><path class="aee-oz2at"/><line x1="6.5" x2="10" y1="6.5" y2="6.5"/><circle class="j9dbowghp"/><line x1="6.5" x2="10" y1="17.5" y2="17.5"/><path class="uk7hr0bhv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:server-shield" {...props}></Icon>
