<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/e63ly1b9u.css';
import '../../css/f/f7z5x_bhc.css';
import '../../css/n/nxobwlaew.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="e63ly1b9u"/><path class="f7z5x_bhc"/><path class="nxobwlaew"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cloud-sync" {...props}></Icon>
