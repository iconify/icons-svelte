<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sw3i5xwlh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sw3i5xwlh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:terraform-solid" {...props}></Icon>
