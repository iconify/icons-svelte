<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mzmde1eda.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mzmde1eda"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:puppet-logo" {...props}></Icon>
