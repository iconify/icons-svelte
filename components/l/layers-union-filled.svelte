<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rmo0irbyv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rmo0irbyv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:layers-union-filled" {...props}></Icon>
