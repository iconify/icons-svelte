<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tk4z7ub6i.css';
import '../../css/p/pmcsz7wcc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="tk4z7ub6i"/><path class="pmcsz7wcc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:mstream" {...props}></Icon>
