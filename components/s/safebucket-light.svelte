<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rjprc2bzd.css';
import '../../css/k/k10oudb4u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="rjprc2bzd"/><path class="k10oudb4u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:safebucket-light" {...props}></Icon>
