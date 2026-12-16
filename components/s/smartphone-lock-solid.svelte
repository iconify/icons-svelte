<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vi383rbaw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vi383rbaw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:smartphone-lock-solid" {...props}></Icon>
