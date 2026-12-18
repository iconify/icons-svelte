<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/ncdikuf1v.css';
import '../../css/q/qfh5hyi2v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="ncdikuf1v"/><path class="qfh5hyi2v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:printer-duo-solid" {...props}></Icon>
