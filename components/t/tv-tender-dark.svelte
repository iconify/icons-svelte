<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mz8cmbw8l.css';
import '../../css/l/lqmf5sjrr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="mz8cmbw8l"/><path class="lqmf5sjrr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:tv-tender-dark" {...props}></Icon>
