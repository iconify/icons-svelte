<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wyl5spb5b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="wyl5spb5b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:tanium" {...props}></Icon>
