<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/odl6l4jby.css';
import '../../css/u/usqemoblp.css';
import '../../css/s/spl7-x-pm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="odl6l4jby wm-k"/><path class="usqemoblp wm-a"/><path class="spl7-x-pm wm-a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:shankh" {...props}></Icon>
