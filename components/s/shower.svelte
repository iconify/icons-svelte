<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/rap2voard.css';
import '../../css/z/z9wouq8va.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rap2voard"/><path class="z9wouq8va"/><line x1="12" x2="11.25" y1="15" y2="18"/><line x1="15" x2="15" y1="15" y2="18.75"/><line x1="18" x2="18.75" y1="15" y2="18"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:shower" {...props}></Icon>
