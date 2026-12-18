<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/w/w9f_ayb1k.css';
import '../../css/n/nnr-p6bue.css';
import '../../css/z/ztpb30a5y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="w9f_ayb1k"/><path class="nnr-p6bue"/><path class="ztpb30a5y"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:inbox-star" {...props}></Icon>
