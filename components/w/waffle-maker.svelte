<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/d4izeb2yj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="d4izeb2yj"/><line x1="18" x2="21.25" y1="12" y2="12"/><line x1="8" x2="8" y1="7.5" y2="16.5"/><line x1="13" x2="13" y1="7.5" y2="16.5"/><line x1="6" x2="15" y1="9.5" y2="9.5"/><line x1="6" x2="15" y1="14.5" y2="14.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:waffle-maker" {...props}></Icon>
