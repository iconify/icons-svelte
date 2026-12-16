<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sv7ay2bxn.css';
import '../../css/v/vfsyfqz8h.css';
import '../../css/z/zkcm6ybph.css';
import '../../css/n/nqsd4gbby.css';
import '../../css/d/dlh8ambyq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="vfsyfqz8h wm-shadow"/><path class="wm-shadow zkcm6ybph"/><path class="nqsd4gbby"/><path class="dlh8ambyq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-brutal:zap-off" {...props}></Icon>
