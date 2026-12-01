<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fqobx_fed.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fqobx_fed"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:circle-play-filled" {...props}></Icon>
