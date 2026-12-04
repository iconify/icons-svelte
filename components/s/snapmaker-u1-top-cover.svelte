<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ouhfzdbqg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ouhfzdbqg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:snapmaker-u1-top-cover" {...props}></Icon>
