<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/de2ulzp7y.css';
import '../../css/h/h964whx4n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="de2ulzp7y"/><path class="h964whx4n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:kiosk-satellite-dark" {...props}></Icon>
