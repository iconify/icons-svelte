<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pg_kln5ns.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pg_kln5ns"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:dns" {...props}></Icon>
