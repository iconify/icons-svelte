<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m9p3mx7qc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m9p3mx7qc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:two-finger-hold-solid" {...props}></Icon>
