<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/ccd3vrbcw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ccd3vrbcw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:react-table-logo" {...props}></Icon>
