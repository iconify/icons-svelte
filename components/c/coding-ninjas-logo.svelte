<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hjpv8bcvy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hjpv8bcvy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:coding-ninjas-logo" {...props}></Icon>
