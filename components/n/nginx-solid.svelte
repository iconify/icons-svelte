<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v1nklcsyx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v1nklcsyx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:nginx-solid" {...props}></Icon>
