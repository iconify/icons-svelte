<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z_qh59-dz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z_qh59-dz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:person-mind-body" {...props}></Icon>
