<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/l/lhhaiucvg.css';
import '../../css/n/ngrp9cvhp.css';
import '../../css/s/sxs9sgcfc.css';
import '../../css/l/lchi3kbkh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="lhhaiucvg"/><path class="ngrp9cvhp"/><path class="sxs9sgcfc"/><path class="lchi3kbkh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:ranking-support-like-question-bold" {...props}></Icon>
