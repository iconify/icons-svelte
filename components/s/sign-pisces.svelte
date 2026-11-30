<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e72vb0bhm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e72vb0bhm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:sign-pisces" {...props}></Icon>
