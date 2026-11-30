<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aoa68dedd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aoa68dedd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:jhipster-logo" {...props}></Icon>
