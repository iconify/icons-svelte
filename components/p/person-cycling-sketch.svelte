<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/u/u9eyt3bxo.css';
import '../../css/y/yehhqybxp.css';
import '../../css/x/xvwqlpg7x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="u9eyt3bxo wm-a"/><path class="wm-k yehhqybxp"/><path class="wm-a xvwqlpg7x"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:person-cycling-sketch" {...props}></Icon>
