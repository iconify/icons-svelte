<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ajfr_kblj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ajfr_kblj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-double-up" {...props}></Icon>
