<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m4kib5dlv.css';
import '../../css/f/fe1v4pbdu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m4kib5dlv"/><path class="fe1v4pbdu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:copy-contrast" {...props}></Icon>
