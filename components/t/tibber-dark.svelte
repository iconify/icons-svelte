<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/un5ipdbkv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="un5ipdbkv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:tibber-dark" {...props}></Icon>
