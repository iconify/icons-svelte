<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dqfp2qbml.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dqfp2qbml"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:laptop-record-solid" {...props}></Icon>
