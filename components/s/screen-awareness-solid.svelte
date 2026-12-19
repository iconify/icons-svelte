<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/duzhf75us.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="duzhf75us"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:screen-awareness-solid" {...props}></Icon>
