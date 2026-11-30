<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kb6-be7pt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kb6-be7pt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:antv-logo" {...props}></Icon>
