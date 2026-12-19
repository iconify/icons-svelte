<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pqc-y_nxr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pqc-y_nxr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:border-bottom-right" {...props}></Icon>
