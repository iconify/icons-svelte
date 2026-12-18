<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/owpb4nbah.css';
import '../../css/s/szjnlyb3v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="owpb4nbah"/><line x1="11.25" x2="11.25" y1="8" y2="5"/><line x1="8.25" x2="14.25" y1="5" y2="5"/><line x1="6.5" x2="3.5" y1="12.75" y2="12.75"/><line x1="3.5" x2="3.5" y1="10.5" y2="15"/><path class="szjnlyb3v"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:engine-alert" {...props}></Icon>
