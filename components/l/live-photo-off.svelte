<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ot_kpt_vb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ot_kpt_vb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:live-photo-off" {...props}></Icon>
