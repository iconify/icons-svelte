<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qf13i7bpg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qf13i7bpg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layer-normalization" {...props}></Icon>
