<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dbwss0bxe.css';
import '../../css/a/aktxs40lt.css';
import '../../css/s/so6awobqx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="dbwss0bxe"/><path class="aktxs40lt"/><circle class="so6awobqx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:la-4x3" {...props}></Icon>
