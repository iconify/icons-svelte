<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uc014unvr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uc014unvr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sonarqube-server-logo" {...props}></Icon>
