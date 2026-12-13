<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t2_pq3goz.css';
import '../../css/v/v27v-8bsy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="t2_pq3goz"/><path class="v27v-8bsy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:run-ai" {...props}></Icon>
