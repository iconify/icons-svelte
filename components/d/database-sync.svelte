<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/ml4qd000w.css';
import '../../css/b/bm7ni20xx.css';
import '../../css/v/vluu69bnq.css';
import '../../css/f/f7z5x_bhc.css';
import '../../css/n/nxobwlaew.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ml4qd000w"/><path class="bm7ni20xx"/><path class="vluu69bnq"/><path class="f7z5x_bhc"/><path class="nxobwlaew"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:database-sync" {...props}></Icon>
