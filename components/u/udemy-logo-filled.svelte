<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lkpg6ccqm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lkpg6ccqm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:udemy-logo-filled" {...props}></Icon>
