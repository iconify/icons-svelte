<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/c/c1hqe7bxo.css';
import '../../css/k/kvg1a644v.css';
import '../../css/o/oibw2mwlq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="c1hqe7bxo"/><path class="kvg1a644v wm-k"/><path class="oibw2mwlq wm-k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:crutch-sketch" {...props}></Icon>
