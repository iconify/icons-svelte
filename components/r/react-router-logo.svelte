<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l6s8xrbla.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l6s8xrbla"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:react-router-logo" {...props}></Icon>
