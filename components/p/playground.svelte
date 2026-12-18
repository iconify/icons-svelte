<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/kqusutbhr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="4.5" x2="19.5" y1="4.5" y2="4.5"/><line x1="6.5" x2="3.5" y1="4.5" y2="20.5"/><line x1="17.5" x2="20.5" y1="4.5" y2="20.5"/><path class="kqusutbhr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:playground" {...props}></Icon>
