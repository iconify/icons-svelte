<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dik350bdd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dik350bdd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:heading-2" {...props}></Icon>
