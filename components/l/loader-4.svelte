<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nrxu8bcvn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nrxu8bcvn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:loader-4" {...props}></Icon>
