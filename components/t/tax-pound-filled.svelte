<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/as9lk5buz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="as9lk5buz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:tax-pound-filled" {...props}></Icon>
