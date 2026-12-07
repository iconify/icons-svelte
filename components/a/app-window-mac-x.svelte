<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/ho9x5cbco.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ho9x5cbco"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:app-window-mac-x" {...props}></Icon>
