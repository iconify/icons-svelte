<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/a/ac75jxb9p.css';
import '../../css/x/xupy__brv.css';
import '../../css/y/yvvqmn1bp.css';
import '../../css/v/vskrasb6c.css';
import '../../css/k/k0nbqosed.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="ac75jxb9p wm-k"/><path class="wm-k xupy__brv"/><path class="wm-k yvvqmn1bp"/><path class="vskrasb6c wm-k"/><path class="k0nbqosed wm-shine"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-anime:arrow-big-right" {...props}></Icon>
