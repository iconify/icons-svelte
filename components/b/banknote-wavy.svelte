<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pu049z0sc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pu049z0sc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:banknote-wavy" {...props}></Icon>
