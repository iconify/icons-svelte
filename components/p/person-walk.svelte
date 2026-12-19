<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mwf4c407c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mwf4c407c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:person-walk" {...props}></Icon>
