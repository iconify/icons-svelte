<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q-s10jwfd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q-s10jwfd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:expand-arrow-diagonal-flip" {...props}></Icon>
