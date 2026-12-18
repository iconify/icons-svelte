<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dkp5_tm2x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dkp5_tm2x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:multiple-cross-cancel-square" {...props}></Icon>
