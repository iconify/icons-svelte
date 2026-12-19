<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mp_oadc8w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mp_oadc8w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rectangle-text-to-image" {...props}></Icon>
