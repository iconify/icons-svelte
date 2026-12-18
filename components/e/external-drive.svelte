<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/ma9s_4boo.css';
import '../../css/p/pe__pb5zk.css';
import '../../css/u/ugvkpz1ch.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ma9s_4boo"/><circle class="pe__pb5zk"/><line x1="9.5" x2="13.5" y1="14.5" y2="14.5"/><path class="ugvkpz1ch"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:external-drive" {...props}></Icon>
