<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/q/qul6vqf9j.css';
import '../../css/h/ht_6e3b4c.css';
import '../../css/s/s2a819ijq.css';
import '../../css/h/hhqf4-b-i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="qul6vqf9j"/><path class="ht_6e3b4c"/><path class="s2a819ijq"/><path class="hhqf4-b-i"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:sms-edit-outline" {...props}></Icon>
