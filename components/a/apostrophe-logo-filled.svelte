<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qw5-ff1mm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qw5-ff1mm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:apostrophe-logo-filled" {...props}></Icon>
