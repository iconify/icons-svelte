<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/ae9hytb0m.css';
import '../../css/h/hg7qh2bmv.css';
import '../../css/f/f7z5x_bhc.css';
import '../../css/n/nxobwlaew.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ae9hytb0m"/><path class="hg7qh2bmv"/><path class="f7z5x_bhc"/><path class="nxobwlaew"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:clock-sync" {...props}></Icon>
