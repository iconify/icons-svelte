<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p_zj6lb6b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p_zj6lb6b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-line-up-no-axes" {...props}></Icon>
