<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mq93-xbhs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mq93-xbhs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sonarqube-cloud-logo" {...props}></Icon>
