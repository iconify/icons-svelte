<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/f3lpqaclw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="12" x2="12" y1="20.5" y2="19.5"/><line x1="12" x2="12" y1="15" y2="13.5"/><line x1="12" x2="12" y1="9" y2="4"/><path class="f3lpqaclw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:arrow-dashed-up" {...props}></Icon>
