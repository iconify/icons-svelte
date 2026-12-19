<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ucbs5hb6j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ucbs5hb6j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:data-warehouse" {...props}></Icon>
