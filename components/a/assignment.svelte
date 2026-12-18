<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/nxt32e1gw.css';
import '../../css/r/rdaas307z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="nxt32e1gw"/><line x1="11.5" x2="17" y1="7.5" y2="7.5"/><line x1="11.5" x2="17" y1="11" y2="11"/><path class="rdaas307z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:assignment" {...props}></Icon>
