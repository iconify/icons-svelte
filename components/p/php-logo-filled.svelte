<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cwiwe9wqn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cwiwe9wqn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:php-logo-filled" {...props}></Icon>
