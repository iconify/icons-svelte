<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/yeh3lkbxm.css';
import '../../css/k/kak11ccsf.css';
import '../../css/a/aptyi86hr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="yeh3lkbxm"/><path class="kak11ccsf"/><path class="aptyi86hr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:backup" {...props}></Icon>
