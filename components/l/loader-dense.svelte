<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rog40jbpo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rog40jbpo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:loader-dense" {...props}></Icon>
