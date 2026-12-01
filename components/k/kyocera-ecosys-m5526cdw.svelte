<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r4qqn8bah.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r4qqn8bah"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:kyocera-ecosys-m5526cdw" {...props}></Icon>
