<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/si89s52dn.css';
import '../../css/c/cu6so-m6c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="si89s52dn"/><circle class="cu6so-m6c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:pw-1x1" {...props}></Icon>
