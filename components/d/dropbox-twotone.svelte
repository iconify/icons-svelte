<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/i/igbf59b5u.css';
import '../../css/g/g4tzwtbrm.css';
import '../../css/d/dawra4fsl.css';
import '../../css/v/vzf3xpydj.css';
import '../../css/a/a1rxj0bmv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="igbf59b5u"/><path class="g4tzwtbrm"/><path class="dawra4fsl"/><path class="vzf3xpydj"/><path class="a1rxj0bmv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:dropbox-twotone" {...props}></Icon>
