<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pmrmoz_kp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pmrmoz_kp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:inertia-logo" {...props}></Icon>
