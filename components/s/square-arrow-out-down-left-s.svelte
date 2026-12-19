<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uj1ee_zfv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uj1ee_zfv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-arrow-out-down-left-s" {...props}></Icon>
