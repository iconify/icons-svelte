<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ee_eefcsx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="ee_eefcsx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:zfs-rent-light" {...props}></Icon>
