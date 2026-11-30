<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k99r81pde.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k99r81pde"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:dask-logo-filled" {...props}></Icon>
