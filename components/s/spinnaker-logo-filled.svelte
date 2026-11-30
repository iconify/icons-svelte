<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ovh35z7vd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ovh35z7vd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:spinnaker-logo-filled" {...props}></Icon>
