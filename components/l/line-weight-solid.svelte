<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r02hnzrzd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r02hnzrzd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:line-weight-solid" {...props}></Icon>
