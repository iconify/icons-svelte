<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w2oqcbcbs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w2oqcbcbs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:smartphone-record-solid" {...props}></Icon>
