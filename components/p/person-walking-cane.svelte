<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zzknrxnlt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zzknrxnlt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:person-walking-cane" {...props}></Icon>
