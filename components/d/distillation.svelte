<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ecc5_tbrx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ecc5_tbrx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:distillation" {...props}></Icon>
